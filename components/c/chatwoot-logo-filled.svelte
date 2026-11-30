<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g95atbbgc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g95atbbgc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:chatwoot-logo-filled" {...props}></Icon>

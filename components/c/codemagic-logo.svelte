<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rc3lver0e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rc3lver0e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:codemagic-logo" {...props}></Icon>

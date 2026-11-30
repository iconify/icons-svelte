<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bp6idu03e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bp6idu03e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:qwik-logo-filled" {...props}></Icon>

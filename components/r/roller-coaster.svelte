<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/foa0r2era.css';
import '../../css/o/okhlhu4gt.css';
import '../../css/u/u0vowkb7c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="foa0r2era wm-k"/><path class="okhlhu4gt wm-s"/><path class="u0vowkb7c wm-s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-bauhaus:roller-coaster" {...props}></Icon>

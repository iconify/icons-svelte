<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/r/r6jcm9klw.css';
import '../../css/y/ymq8g8z1f.css';
import '../../css/s/s16gmkbml.css';
import '../../css/i/i2x_7xbvh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="r6jcm9klw"/><path class="wm-a ymq8g8z1f"/><path class="s16gmkbml wm-k"/><path class="i2x_7xbvh wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:folder-closed-sketch" {...props}></Icon>

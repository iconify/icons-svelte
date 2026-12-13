<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/ji_5xibyu.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/fem37ac5z.css';
import '../../css/z/z5xbstbbf.css';
import '../../css/x/xgp9xq0-j.css';
import '../../css/u/up4rwfbbw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ji_5xibyu secondary"/><g class="dt0cm9dhy primary"><path class="fem37ac5z"/><path class="z5xbstbbf"/><path class="xgp9xq0-j"/><path class="up4rwfbbw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:hard-drive-check-duo" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/f/fk1441u4a.css';
import '../../css/d/dfkn0fbue.css';
import '../../css/t/t-g0yibba.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="fk1441u4a"/><path class="dfkn0fbue"/><path class="t-g0yibba"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:forward-item-outline" {...props}></Icon>

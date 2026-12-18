<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/j6rhkgbsi.css';
import '../../css/j/jj9w_s55v.css';
import '../../css/y/yi8mv6xcz.css';
import '../../css/s/sqbhk3-gb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="j6rhkgbsi"/><path class="jj9w_s55v"/><circle class="yi8mv6xcz"/><circle class="sqbhk3-gb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:mahjong-tile" {...props}></Icon>

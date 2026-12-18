<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/y/yl6o83_mn.css';
import '../../css/z/zxvr19qbr.css';
import '../../css/o/oj0mme7cg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="yl6o83_mn"/><path class="zxvr19qbr"/><path class="oj0mme7cg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:close-square" {...props}></Icon>

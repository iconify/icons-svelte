<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/m/mreuc5brh.css';
import '../../css/w/w63aelb5i.css';
import '../../css/p/pfjv3r7kf.css';
import '../../css/d/d10x6-bzx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="mreuc5brh"/><path class="w63aelb5i"/><path class="pfjv3r7kf"/><path class="d10x6-bzx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:swatch-book" {...props}></Icon>

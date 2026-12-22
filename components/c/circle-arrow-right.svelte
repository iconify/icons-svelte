<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/b/bff72ubqx.css';
import '../../css/h/hnqbfgbcj.css';
import '../../css/z/zvorunf1n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="bff72ubqx"/><path class="hnqbfgbcj"/><path class="zvorunf1n"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:circle-arrow-right" {...props}></Icon>

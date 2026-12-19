<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/q/qkllh3m2d.css';
import '../../css/q/qmv9e3ktr.css';
import '../../css/k/ko5t2mbml.css';
import '../../css/i/ip5nmrboy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qkllh3m2d"/><path class="qmv9e3ktr"/><path class="ko5t2mbml"/><path class="ip5nmrboy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:key-square" {...props}></Icon>

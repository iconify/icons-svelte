<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/g/g4dq8x44y.css';
import '../../css/y/ykb0c6b_m.css';
import '../../css/y/yyebfgbch.css';
import '../../css/w/wujpvubkf.css';
import '../../css/f/fzfk2bcta.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="g4dq8x44y"/><path class="ykb0c6b_m"/><path class="yyebfgbch"/><path class="wujpvubkf"/><path class="fzfk2bcta"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:heading-2" {...props}></Icon>

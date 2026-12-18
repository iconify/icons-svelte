<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/f2pqn5bcc.css';
import '../../css/b/bxz0n-bjj.css';
import '../../css/s/s7ohnhblw.css';
import '../../css/v/vge05lbog.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="f2pqn5bcc"/><path class="bxz0n-bjj"/><path class="s7ohnhblw"/><path class="vge05lbog"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:credit-card" {...props}></Icon>

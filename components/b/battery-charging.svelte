<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/y/ywa1l_bxk.css';
import '../../css/b/b6ibkqbyk.css';
import '../../css/a/awqtkvbqf.css';
import '../../css/y/yr1350itd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ywa1l_bxk"/><path class="b6ibkqbyk"/><path class="awqtkvbqf"/><path class="yr1350itd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:battery-charging" {...props}></Icon>

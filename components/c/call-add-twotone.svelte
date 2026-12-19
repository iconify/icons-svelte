<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/d/d2qqsnbjy.css';
import '../../css/q/q6jngzbaq.css';
import '../../css/j/jxhgo-syj.css';
import '../../css/j/j81oo0bvs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="d2qqsnbjy"/><g class="q6jngzbaq"><path class="jxhgo-syj"/><path class="j81oo0bvs"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:call-add-twotone" {...props}></Icon>

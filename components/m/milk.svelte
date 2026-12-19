<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/f1trvukqi.css';
import '../../css/k/kqd848bwy.css';
import '../../css/s/smcyxbd0b.css';
import '../../css/w/wfdgkd47c.css';
import '../../css/n/n8jtimoub.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="f1trvukqi"/><path class="kqd848bwy"/><path class="smcyxbd0b"/><path class="wfdgkd47c"/><path class="n8jtimoub"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:milk" {...props}></Icon>

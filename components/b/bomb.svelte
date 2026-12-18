<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jel-nab3s.css';
import '../../css/e/evjzkmbjp.css';
import '../../css/t/tsm46dbwn.css';
import '../../css/s/sanvfibaq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jel-nab3s"/><path class="evjzkmbjp"/><path class="tsm46dbwn"/><path class="sanvfibaq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:bomb" {...props}></Icon>

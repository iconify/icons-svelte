<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/g8ga7hjqg.css';
import '../../css/g/gtwzobgua.css';
import '../../css/l/lll41t_iz.css';
import '../../css/k/k-ex7mbjf.css';
import '../../css/d/d13ihksbp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="g8ga7hjqg"/><path class="gtwzobgua"/><path class="lll41t_iz"/><path class="k-ex7mbjf"/><path class="d13ihksbp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:ram-2-broken" {...props}></Icon>

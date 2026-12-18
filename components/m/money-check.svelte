<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/ewqzovghn.css';
import '../../css/h/h7wqe9wcf.css';
import '../../css/r/ruhns1b5h.css';
import '../../css/k/kev74fb5c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ewqzovghn"/><path class="h7wqe9wcf"/><path class="ruhns1b5h"/><path class="kev74fb5c"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:money-check" {...props}></Icon>

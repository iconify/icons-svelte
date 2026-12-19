<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/ny4ybqbzc.css';
import '../../css/l/lb33meb7q.css';
import '../../css/a/ahoy17bma.css';
import '../../css/s/s7u_8bx6d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ny4ybqbzc"/><path class="lb33meb7q"/><path class="ahoy17bma"/><path class="s7u_8bx6d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:ranking-twotone" {...props}></Icon>

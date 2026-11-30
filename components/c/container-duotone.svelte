<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/y/ylj9ssb8i.css';
import '../../css/e/ewtkoz1kq.css';
import '../../css/r/r-dqmth4j.css';
import '../../css/p/pawav6_sv.css';
import '../../css/n/n-hvdq5-u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ylj9ssb8i"/><path class="ylj9ssb8i"/><path class="ewtkoz1kq"/><path class="r-dqmth4j"/><path class="pawav6_sv"/><path class="n-hvdq5-u"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:container-duotone" {...props}></Icon>

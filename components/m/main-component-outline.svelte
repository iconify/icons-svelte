<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/g/g435s8bon.css';
import '../../css/a/arzf6c7nq.css';
import '../../css/a/ar7ia8bqh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="g435s8bon"/><path class="arzf6c7nq"/><path class="ar7ia8bqh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:main-component-outline" {...props}></Icon>

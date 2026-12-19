<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/q/qyyhfnb7a.css';
import '../../css/r/rgj48jfdl.css';
import '../../css/h/hzp9jpbyj.css';
import '../../css/j/jnecarbtn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="qyyhfnb7a"/><path class="rgj48jfdl"/><path class="hzp9jpbyj"/><path class="jnecarbtn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:category-2-outline" {...props}></Icon>

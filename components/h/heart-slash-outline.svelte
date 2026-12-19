<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/w/wqlqp4bkw.css';
import '../../css/g/g87k_q6wj.css';
import '../../css/b/book9sb4q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="wqlqp4bkw"/><path class="g87k_q6wj"/><path class="book9sb4q"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:heart-slash-outline" {...props}></Icon>

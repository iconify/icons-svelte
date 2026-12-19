<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/w/w5s40ku-r.css';
import '../../css/m/m7_lklghd.css';
import '../../css/f/fjhgcxblj.css';
import '../../css/k/kajtctndk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="w5s40ku-r"/><path class="m7_lklghd"/><path class="fjhgcxblj"/><path class="kajtctndk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:grid-3-bold" {...props}></Icon>

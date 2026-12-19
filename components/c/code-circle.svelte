<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/z/z8b7mjkdd.css';
import '../../css/a/avt0t2qpj.css';
import '../../css/e/ey-iqibqg.css';
import '../../css/f/fzsprd62p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="z8b7mjkdd"/><path class="avt0t2qpj"/><path class="ey-iqibqg"/><path class="fzsprd62p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:code-circle" {...props}></Icon>

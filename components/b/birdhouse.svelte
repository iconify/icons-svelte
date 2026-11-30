<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/oiu-3i4pj.css';
import '../../css/l/lj-ueubsc.css';
import '../../css/h/h39yw0bfu.css';
import '../../css/o/o8od38cnm.css';
import '../../css/x/x7l62dbxq.css';
import '../../css/s/svm24sbvp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="oiu-3i4pj"/><path class="lj-ueubsc"/><path class="h39yw0bfu"/><path class="o8od38cnm"/><path class="x7l62dbxq"/><path class="svm24sbvp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:birdhouse" {...props}></Icon>

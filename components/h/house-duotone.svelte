<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/q/qc-qo0m-p.css';
import '../../css/g/g--hiu7dt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="qc-qo0m-p"/><path class="g--hiu7dt"/><path class="qc-qo0m-p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:house-duotone" {...props}></Icon>

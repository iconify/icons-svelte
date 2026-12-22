<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/a/asv9obbqb.css';
import '../../css/n/n6a5fsugt.css';
import '../../css/j/jl60owgha.css';
import '../../css/q/qjx8enf7z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="asv9obbqb"/><path class="n6a5fsugt"/><path class="jl60owgha"/><path class="qjx8enf7z"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:cake-slice" {...props}></Icon>

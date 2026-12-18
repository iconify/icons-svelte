<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zro_j6boq.css';
import '../../css/z/zjkk-dbnw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zro_j6boq"/><path class="zjkk-dbnw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:piechart-01-solid" {...props}></Icon>

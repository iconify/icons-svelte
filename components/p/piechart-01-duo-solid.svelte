<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w7d4nac2h.css';
import '../../css/z/zro_j6boq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w7d4nac2h"/><path class="zro_j6boq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:piechart-01-duo-solid" {...props}></Icon>

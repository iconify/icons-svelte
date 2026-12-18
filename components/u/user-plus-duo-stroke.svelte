<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n4noo8bcv.css';
import '../../css/w/wa64k_bga.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n4noo8bcv"/><path class="wa64k_bga"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:user-plus-duo-stroke" {...props}></Icon>

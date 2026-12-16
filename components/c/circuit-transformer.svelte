<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/ktpetoe_f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ktpetoe_f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:circuit-transformer" {...props}></Icon>

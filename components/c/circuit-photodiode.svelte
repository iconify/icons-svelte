<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ebm3wbv1a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ebm3wbv1a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:circuit-photodiode" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/slm57-63t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="slm57-63t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:mountain" {...props}></Icon>

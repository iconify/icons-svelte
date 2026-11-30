<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/smkn_l4lc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="smkn_l4lc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:slash" {...props}></Icon>

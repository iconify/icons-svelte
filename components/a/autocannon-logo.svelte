<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/drwza_b_g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="drwza_b_g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:autocannon-logo" {...props}></Icon>

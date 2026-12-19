<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m0lvwxbrp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m0lvwxbrp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-column-no-axes" {...props}></Icon>

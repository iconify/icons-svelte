<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k_j2wovxn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k_j2wovxn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-proportion" {...props}></Icon>

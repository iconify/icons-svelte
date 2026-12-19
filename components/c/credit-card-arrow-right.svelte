<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g_z_r1b7l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g_z_r1b7l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:credit-card-arrow-right" {...props}></Icon>

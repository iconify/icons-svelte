<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rlly7hk_z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rlly7hk_z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:align-top" {...props}></Icon>

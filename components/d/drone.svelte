<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/moth4cc6a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="moth4cc6a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:drone" {...props}></Icon>

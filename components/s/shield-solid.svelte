<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hc4ljccac.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hc4ljccac"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:shield-solid" {...props}></Icon>

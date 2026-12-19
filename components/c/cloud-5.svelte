<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lbz22nseu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lbz22nseu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:cloud-5" {...props}></Icon>

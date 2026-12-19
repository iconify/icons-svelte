<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hjm6-pbpi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hjm6-pbpi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:search-code" {...props}></Icon>

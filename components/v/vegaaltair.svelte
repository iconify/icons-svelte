<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k_4vovb2k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k_4vovb2k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg:vegaaltair" {...props}></Icon>

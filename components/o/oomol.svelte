<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rkhoq2yln.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rkhoq2yln"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:oomol" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rs7it5b2x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rs7it5b2x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-2-columns-wide" {...props}></Icon>

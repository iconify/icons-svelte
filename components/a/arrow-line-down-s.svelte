<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a7020bcgp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a7020bcgp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-line-down-s" {...props}></Icon>

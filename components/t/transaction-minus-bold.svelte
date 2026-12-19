<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gbgbe-bhs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gbgbe-bhs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:transaction-minus-bold" {...props}></Icon>

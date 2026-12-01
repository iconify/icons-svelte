<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v2h_fjyte.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v2h_fjyte"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:align-box-left-stretch-filled" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/urc26bbgv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="urc26bbgv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:collapse-simple" {...props}></Icon>

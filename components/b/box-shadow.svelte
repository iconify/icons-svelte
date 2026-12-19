<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gtto_t2na.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gtto_t2na"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:box-shadow" {...props}></Icon>

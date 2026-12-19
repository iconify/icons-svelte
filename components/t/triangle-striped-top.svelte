<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vlwdzezqj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vlwdzezqj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:triangle-striped-top" {...props}></Icon>

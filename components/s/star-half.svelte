<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n9bb0hbag.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n9bb0hbag"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:star-half" {...props}></Icon>

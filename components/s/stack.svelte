<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cbl7yobek.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cbl7yobek"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:stack" {...props}></Icon>

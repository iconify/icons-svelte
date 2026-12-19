<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ae7hbobcp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ae7hbobcp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:gpt" {...props}></Icon>

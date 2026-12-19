<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ae7xrwb_u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ae7xrwb_u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:egg" {...props}></Icon>

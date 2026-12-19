<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aax3zjz8e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="aax3zjz8e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:use-as-mark" {...props}></Icon>

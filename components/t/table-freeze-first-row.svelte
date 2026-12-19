<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yhu9ory2e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yhu9ory2e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:table-freeze-first-row" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l96uutbiz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l96uutbiz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-panel-right-2" {...props}></Icon>

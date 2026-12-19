<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zkgvyq56y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zkgvyq56y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-top-bar" {...props}></Icon>

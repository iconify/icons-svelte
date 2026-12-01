<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nx3cogbkq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nx3cogbkq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:layout-navbar-inactive-filled" {...props}></Icon>

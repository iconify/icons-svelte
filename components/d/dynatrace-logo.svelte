<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xub8yobmy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xub8yobmy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:dynatrace-logo" {...props}></Icon>

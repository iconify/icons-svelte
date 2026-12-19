<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ilb7ekrni.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ilb7ekrni"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-heart" {...props}></Icon>

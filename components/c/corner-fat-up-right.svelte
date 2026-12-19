<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g80d7hbdo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g80d7hbdo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:corner-fat-up-right" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u3-uggf6w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u3-uggf6w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-chevron-up" {...props}></Icon>

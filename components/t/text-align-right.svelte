<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dqy1mf1uy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dqy1mf1uy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:text-align-right" {...props}></Icon>

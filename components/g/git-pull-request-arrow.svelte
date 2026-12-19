<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aag-7kbpg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="aag-7kbpg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:git-pull-request-arrow" {...props}></Icon>

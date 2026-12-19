<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aan-czboe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="aan-czboe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:squares-union-arrow-down-right" {...props}></Icon>

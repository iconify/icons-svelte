<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/akmit_ede.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="akmit_ede"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:sort-arrow-down-z-a" {...props}></Icon>

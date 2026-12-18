<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v0hy9gfvs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v0hy9gfvs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:bone" {...props}></Icon>

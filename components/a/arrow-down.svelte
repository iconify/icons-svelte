<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yzqrh82je.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yzqrh82je"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:arrow-down" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/ropxeb6op.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ropxeb6op"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:git-pull-request" {...props}></Icon>

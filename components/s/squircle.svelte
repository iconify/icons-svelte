<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ivymhjbhq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ivymhjbhq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:squircle" {...props}></Icon>

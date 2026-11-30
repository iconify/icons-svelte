<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/okau6yj1o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="okau6yj1o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:chevron-up" {...props}></Icon>

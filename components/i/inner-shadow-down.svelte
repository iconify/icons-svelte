<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i_fclrb7s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i_fclrb7s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:inner-shadow-down" {...props}></Icon>

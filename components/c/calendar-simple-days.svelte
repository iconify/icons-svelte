<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v_5o1whkz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v_5o1whkz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:calendar-simple-days" {...props}></Icon>

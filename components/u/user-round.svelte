<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jh4t43b5o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jh4t43b5o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:user-round" {...props}></Icon>

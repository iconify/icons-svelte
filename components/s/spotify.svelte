<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t22glrb7u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t22glrb7u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="reicon:spotify" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/akkq_fbjz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="akkq_fbjz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:user-pencil" {...props}></Icon>

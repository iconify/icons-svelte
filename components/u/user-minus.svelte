<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bmv9aebpi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bmv9aebpi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:user-minus" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ob7jnogtn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ob7jnogtn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:window-arrow-down" {...props}></Icon>

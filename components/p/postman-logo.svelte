<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oml8xrejq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oml8xrejq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:postman-logo" {...props}></Icon>

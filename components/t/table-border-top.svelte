<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g-537_bal.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g-537_bal"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:table-border-top" {...props}></Icon>

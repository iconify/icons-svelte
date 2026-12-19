<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cz2pveb6n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cz2pveb6n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:flask" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h7xfhg9zw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h7xfhg9zw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rectangle-actual-size" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gmb9lq9-f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gmb9lq9-f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:heading-5" {...props}></Icon>

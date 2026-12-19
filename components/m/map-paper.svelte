<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uef5_6y8s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uef5_6y8s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:map-paper" {...props}></Icon>

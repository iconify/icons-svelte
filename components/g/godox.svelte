<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vee6qacku.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vee6qacku"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:godox" {...props}></Icon>

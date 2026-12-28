<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wkepn8bks.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wkepn8bks"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:parallelogram-filled" {...props}></Icon>

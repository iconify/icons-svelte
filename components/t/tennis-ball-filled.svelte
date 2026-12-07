<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r1a5gjm9v.css';
import '../../css/m/myq6p4b6c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r1a5gjm9v"/><path class="myq6p4b6c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:tennis-ball-filled" {...props}></Icon>

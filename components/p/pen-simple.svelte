<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gtdng1gvw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gtdng1gvw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:pen-simple" {...props}></Icon>

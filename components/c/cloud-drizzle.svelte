<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x3p49psku.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x3p49psku"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:cloud-drizzle" {...props}></Icon>

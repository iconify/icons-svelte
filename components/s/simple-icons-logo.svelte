<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ojudzrbok.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ojudzrbok"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:simple-icons-logo" {...props}></Icon>

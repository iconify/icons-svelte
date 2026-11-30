<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w8t5mda8o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w8t5mda8o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:shopware-logo" {...props}></Icon>

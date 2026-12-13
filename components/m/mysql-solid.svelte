<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tdquw4ttz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tdquw4ttz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:mysql-solid" {...props}></Icon>

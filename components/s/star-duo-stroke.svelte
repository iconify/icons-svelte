<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ozjce3ydu.css';
import '../../css/g/gkypcoxmf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ozjce3ydu"/><path class="gkypcoxmf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:star-duo-stroke" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o1ti6sbhd.css';
import '../../css/b/bk82xdbyi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o1ti6sbhd"/><path class="bk82xdbyi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:arrow-right-duo-stroke" {...props}></Icon>

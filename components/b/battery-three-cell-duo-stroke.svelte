<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qi4iqdggy.css';
import '../../css/q/qyknklbbj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qi4iqdggy"/><path class="qyknklbbj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:battery-three-cell-duo-stroke" {...props}></Icon>

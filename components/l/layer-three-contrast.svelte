<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dae7ifnrj.css';
import '../../css/b/bkn-7q-dd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dae7ifnrj"/><path class="bkn-7q-dd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:layer-three-contrast" {...props}></Icon>

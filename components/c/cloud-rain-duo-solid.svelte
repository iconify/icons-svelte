<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/ty62rdbml.css';
import '../../css/s/svu2-7bpk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ty62rdbml"/><path clip-rule="evenodd" class="svu2-7bpk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:cloud-rain-duo-solid" {...props}></Icon>

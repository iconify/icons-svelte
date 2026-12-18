<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/loq9vnbcd.css';
import '../../css/f/f01scd0-o.css';
import '../../css/l/laxdzv83w.css';
import '../../css/g/gksprd_vm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="loq9vnbcd"/><path class="f01scd0-o"/><path class="laxdzv83w"/><path class="gksprd_vm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:fitness-run" {...props}></Icon>

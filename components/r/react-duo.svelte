<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gsz5igane.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/b_6yf9bke.css';
import '../../css/y/ypqotqfuz.css';
import '../../css/h/h5gz6jbcm.css';
import '../../css/v/v3ocqybxk.css';
import '../../css/z/zrlh-6b7n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gsz5igane secondary"/><g class="dt0cm9dhy primary"><path class="b_6yf9bke"/><path class="ypqotqfuz"/><path class="h5gz6jbcm"/><path class="v3ocqybxk"/><path class="zrlh-6b7n"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:react-duo" {...props}></Icon>
